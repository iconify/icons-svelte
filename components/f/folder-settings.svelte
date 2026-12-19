<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u37xpcdnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u37xpcdnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-settings" {...props}></Icon>
