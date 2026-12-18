<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/inbjtrb-l.css';
import '../../css/u/uwx1igfxn.css';
import '../../css/s/s3mbff3jb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="inbjtrb-l"/><path class="uwx1igfxn"/><path class="s3mbff3jb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:bell-off" {...props}></Icon>
