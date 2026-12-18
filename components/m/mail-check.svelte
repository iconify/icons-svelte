<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fcay35dff.css';
import '../../css/o/oj_ni1jof.css';
import '../../css/a/a1e46vbik.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fcay35dff"/><path class="oj_ni1jof"/><path class="a1e46vbik"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:mail-check" {...props}></Icon>
