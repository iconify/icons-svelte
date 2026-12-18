<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zd121zbxv.css';
import '../../css/z/zi7jbyu4f.css';
import '../../css/j/jo7at5bmp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zd121zbxv"/><path class="zi7jbyu4f"/><path class="jo7at5bmp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:login" {...props}></Icon>
