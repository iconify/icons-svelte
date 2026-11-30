<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oaqm0ub5a.css';
import '../../css/o/ozjg6nunt.css';
import '../../css/u/uc33krmrg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oaqm0ub5a"/><path class="ozjg6nunt"/><path class="uc33krmrg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:book-marked-duotone" {...props}></Icon>
