<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b1dk92bgj.css';
import '../../css/b/bb15qcz2p.css';
import '../../css/g/ga96xlbjk.css';
import '../../css/y/ydamyjurx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b1dk92bgj"/><path class="bb15qcz2p"/><path class="ga96xlbjk"/><path class="ydamyjurx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:webcam" {...props}></Icon>
