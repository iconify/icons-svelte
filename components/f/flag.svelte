<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/m/mam4a4gni.css';
import '../../css/p/pcdp9kbif.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="mam4a4gni"/><path class="pcdp9kbif"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:flag" {...props}></Icon>
