<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9tr6bcfx.css';
import '../../css/e/e3sbeusff.css';
import '../../css/y/y7g3r1wkf.css';
import '../../css/m/mwdlutbzj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="e3sbeusff"/><path class="y7g3r1wkf"/><path class="mwdlutbzj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:mail-account-01" {...props}></Icon>
