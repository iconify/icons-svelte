<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u-7wubbyi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="u-7wubbyi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shoe-solid" {...props}></Icon>
