<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/edxzlcb7j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="edxzlcb7j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:icomoon-logo" {...props}></Icon>
