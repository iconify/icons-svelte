<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dfj-8b9ct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dfj-8b9ct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-open" {...props}></Icon>
