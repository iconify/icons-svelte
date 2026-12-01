<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s2c9f4a3y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s2c9f4a3y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-nervous-filled" {...props}></Icon>
