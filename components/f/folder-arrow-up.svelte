<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gvtr06ure.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gvtr06ure"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:folder-arrow-up" {...props}></Icon>
