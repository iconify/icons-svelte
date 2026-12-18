<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rfj7njbzp.css';
import '../../css/g/gt69hobsi.css';
import '../../css/y/ys8zvrbek.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rfj7njbzp"/><path class="gt69hobsi"/><path class="ys8zvrbek"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:shapes" {...props}></Icon>
