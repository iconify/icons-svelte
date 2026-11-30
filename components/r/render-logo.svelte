<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o70dpn-le.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o70dpn-le"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:render-logo" {...props}></Icon>
