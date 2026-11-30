<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dwu4vnbly.css';
import '../../css/k/kk51i4_oo.css';
import '../../css/q/qcv1kk_ce.css';
import '../../css/a/al9dscbtm.css';
import '../../css/u/unxjolb4d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dwu4vnbly"/><path class="kk51i4_oo"/><path class="qcv1kk_ce"/><path class="al9dscbtm"/><path class="unxjolb4d"/><path class="kk51i4_oo"/><path class="qcv1kk_ce"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:user-lock-duotone" {...props}></Icon>
