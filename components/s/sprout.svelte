<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a0_9ycbwr.css';
import '../../css/b/b7dr28b0s.css';
import '../../css/u/udyjk172b.css';
import '../../css/b/bb-1twxyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a0_9ycbwr"/><path class="b7dr28b0s"/><path class="udyjk172b"/><path class="bb-1twxyo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:sprout" {...props}></Icon>
