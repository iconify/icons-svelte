<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/t/tkih76bgk.css';
import '../../css/l/lgl8geypu.css';
import '../../css/a/aobt44f-f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="tkih76bgk"/><path class="lgl8geypu"/><path class="aobt44f-f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:voicemail" {...props}></Icon>
