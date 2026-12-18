<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y15lf_2vw.css';
import '../../css/y/yp9ci1cal.css';
import '../../css/y/yrrh9z9_u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y15lf_2vw"/><circle class="yp9ci1cal"/><path class="yrrh9z9_u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:windmill" {...props}></Icon>
