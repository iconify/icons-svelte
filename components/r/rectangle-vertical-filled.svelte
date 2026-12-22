<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sz2v316ng.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sz2v316ng"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:rectangle-vertical-filled" {...props}></Icon>
