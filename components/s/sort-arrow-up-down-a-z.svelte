<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lvadpr7gx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lvadpr7gx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sort-arrow-up-down-a-z" {...props}></Icon>
