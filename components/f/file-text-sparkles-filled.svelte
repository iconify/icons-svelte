<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ufzywrbee.css';
import '../../css/q/qiqc24nqb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ufzywrbee"/><path class="qiqc24nqb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:file-text-sparkles-filled" {...props}></Icon>
