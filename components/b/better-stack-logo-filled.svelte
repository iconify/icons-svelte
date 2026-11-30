<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/opr0e2p-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="opr0e2p-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:better-stack-logo-filled" {...props}></Icon>
