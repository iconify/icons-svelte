<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/s/s0y3xlkel.css';
import '../../css/v/vjfa-m1ik.css';
import '../../css/i/iisqrebja.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="s0y3xlkel"/><path class="vjfa-m1ik"/><path class="iisqrebja"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:folder-pen" {...props}></Icon>
