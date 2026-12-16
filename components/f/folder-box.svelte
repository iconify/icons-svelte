<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nrj6p8qat.css';
import '../../css/o/oh1u2bbei.css';
import '../../css/z/zvv8nm7zg.css';
import '../../css/j/j_l7ft3fr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="oh1u2bbei"/><path class="zvv8nm7zg"/><path class="j_l7ft3fr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:folder-box" {...props}></Icon>
