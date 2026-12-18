<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/p/pjn9m8byz.css';
import '../../css/p/p_ueak1ny.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pjn9m8byz"/><path class="p_ueak1ny"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kubai-line:cloud-backup" {...props}></Icon>
