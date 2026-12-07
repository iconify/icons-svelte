<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b3c34zs0s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b3c34zs0s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:carets-from-axis-vertical" {...props}></Icon>
