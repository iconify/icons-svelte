<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/f/fxyn1lntg.css';
import '../../css/o/oe-v6jb4s.css';
import '../../css/q/qexin5b0s.css';
import '../../css/o/od2rfnbhy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="fxyn1lntg"/><path class="oe-v6jb4s"/><path class="qexin5b0s"/><path class="od2rfnbhy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:radar" {...props}></Icon>
