<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iqy-9_e9x.css';
import '../../css/w/wbk0-vbry.css';
import '../../css/h/hmm096bwg.css';
import '../../css/n/ndvbo2bpn.css';
import '../../css/x/x_qpfvurz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iqy-9_e9x wm-a"/><path class="wbk0-vbry wm-k"/><path class="hmm096bwg wm-k"/><path class="ndvbo2bpn wm-k"/><path class="wm-k x_qpfvurz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:black-cat" {...props}></Icon>
