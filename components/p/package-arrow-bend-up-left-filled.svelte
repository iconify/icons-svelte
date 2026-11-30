<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e2270_bwc.css';
import '../../css/e/ensoy8-wd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e2270_bwc"/><path clip-rule="evenodd" class="ensoy8-wd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:package-arrow-bend-up-left-filled" {...props}></Icon>
