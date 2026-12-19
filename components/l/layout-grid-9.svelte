<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e1glqeb-k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e1glqeb-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-grid-9" {...props}></Icon>
