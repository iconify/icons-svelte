<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jxen63bkg.css';
import '../../css/o/ocxqdgbuk.css';
import '../../css/n/nqje1ebgs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="2.75" y2="4.5"/><path class="jxen63bkg"/><path class="ocxqdgbuk"/><line x1="2.75" x2="21.25" y1="16.75" y2="16.75"/><path class="nqje1ebgs"/><line x1="4" x2="20" y1="19.25" y2="19.25"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:mosquito-net" {...props}></Icon>
