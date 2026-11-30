<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jqtk-tbdi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jqtk-tbdi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:angular-logo" {...props}></Icon>
