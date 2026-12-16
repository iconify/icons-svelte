<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hkq0mxb2z.css';
import '../../css/q/qbknfqbkf.css';
import '../../css/i/i2atomrai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hkq0mxb2z wm-a"/><path class="qbknfqbkf wm-a"/><path class="i2atomrai wm-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:square-split-horizontal" {...props}></Icon>
