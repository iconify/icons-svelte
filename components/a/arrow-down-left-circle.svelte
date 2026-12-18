<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xht48ubgz.css';
import '../../css/b/b5omqob-v.css';
import '../../css/h/hq2x556mp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xht48ubgz"/><path class="b5omqob-v"/><path class="hq2x556mp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:arrow-down-left-circle" {...props}></Icon>
