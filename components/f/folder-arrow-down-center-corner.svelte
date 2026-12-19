<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u97up3eeu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u97up3eeu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-arrow-down-center-corner" {...props}></Icon>
