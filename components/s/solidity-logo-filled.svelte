<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lgqji7f9x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lgqji7f9x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:solidity-logo-filled" {...props}></Icon>
