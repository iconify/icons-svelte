<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/x/xy3nfobms.css';
import '../../css/r/rtdpbcxdo.css';
import '../../css/k/kozof-gqr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="xy3nfobms"/><circle class="rtdpbcxdo"/><circle class="kozof-gqr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:users-plus" {...props}></Icon>
