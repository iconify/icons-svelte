<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/okqcl8h3m.css';
import '../../css/h/hr2odxbdd.css';
import '../../css/z/zq164wtub.css';
import '../../css/r/rkhcgsbdl.css';
import '../../css/u/ug3z9lush.css';
import '../../css/s/sf18ipb3a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="okqcl8h3m"/><path class="hr2odxbdd"/><path class="zq164wtub"/><path class="rkhcgsbdl"/><path class="ug3z9lush"/><path class="sf18ipb3a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sort-ascending-duotone" {...props}></Icon>
