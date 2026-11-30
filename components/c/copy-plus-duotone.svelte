<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pn1hbltyw.css';
import '../../css/q/ql8iusbae.css';
import '../../css/o/owbv6xbdd.css';
import '../../css/z/zlf7r1kic.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pn1hbltyw"/><path class="ql8iusbae"/><path class="owbv6xbdd"/><path class="pn1hbltyw"/><path class="zlf7r1kic"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:copy-plus-duotone" {...props}></Icon>
