<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aj05q368w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aj05q368w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:archive-close" {...props}></Icon>
