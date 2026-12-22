<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nel-n_3xq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nel-n_3xq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:navigation-off-filled" {...props}></Icon>
