<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b_mqenlqt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b_mqenlqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:swift-logo-filled" {...props}></Icon>
