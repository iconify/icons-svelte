<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b7n-ycbdc.css';
import '../../css/h/h3-dbacdg.css';
import '../../css/f/f6zj65u1o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="b7n-ycbdc"/><rect class="h3-dbacdg"/><path class="f6zj65u1o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:parcel-locker-lock" {...props}></Icon>
