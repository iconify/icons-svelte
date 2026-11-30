<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oaqm0ub5a.css';
import '../../css/n/nb_catcjy.css';
import '../../css/o/ot8yzyb7e.css';
import '../../css/j/jtt8g10_o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oaqm0ub5a"/><path class="nb_catcjy"/><path class="ot8yzyb7e"/><path class="jtt8g10_o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:book-plus-duotone" {...props}></Icon>
