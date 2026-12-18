<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xlmz24b_r.css';
import '../../css/q/qr0xkeagi.css';
import '../../css/b/b5sk7cfnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xlmz24b_r"/><circle class="qr0xkeagi"/><path class="b5sk7cfnu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pufferfish" {...props}></Icon>
