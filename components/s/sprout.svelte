<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/edx3n5dki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="edx3n5dki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sprout" {...props}></Icon>
