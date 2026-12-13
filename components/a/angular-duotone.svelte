<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/trhjgprvk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="primary trhjgprvk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:angular-duotone" {...props}></Icon>
