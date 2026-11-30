<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o5j34-lvq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o5j34-lvq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:devrant-logo" {...props}></Icon>
