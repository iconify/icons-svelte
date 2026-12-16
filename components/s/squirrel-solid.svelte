<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z87qzbcbs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z87qzbcbs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:squirrel-solid" {...props}></Icon>
