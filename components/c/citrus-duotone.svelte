<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hc4c1dbcn.css';
import '../../css/b/boc-fqb5a.css';
import '../../css/o/oujvi_bbo.css';
import '../../css/u/uzbb7yy_e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hc4c1dbcn"/><path class="hc4c1dbcn"/><path class="boc-fqb5a"/><path class="oujvi_bbo"/><path class="uzbb7yy_e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:citrus-duotone" {...props}></Icon>
