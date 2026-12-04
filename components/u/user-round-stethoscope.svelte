<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/c/cq_38yh9j.css';
import '../../css/f/f9s10ache.css';
import '../../css/q/qcs_7qqsg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cq_38yh9j"/><path class="f9s10ache"/><circle class="qcs_7qqsg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:user-round-stethoscope" {...props}></Icon>
