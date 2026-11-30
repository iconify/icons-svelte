<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/klak9v_5y.css';
import '../../css/e/eibnutbrp.css';
import '../../css/y/ygf6n4b0k.css';
import '../../css/p/p6b0179gf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="klak9v_5y"/><path class="eibnutbrp"/><path class="ygf6n4b0k"/><path class="p6b0179gf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-down-left-duotone" {...props}></Icon>
