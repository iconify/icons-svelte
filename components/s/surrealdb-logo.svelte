<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uujsbiblu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uujsbiblu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:surrealdb-logo" {...props}></Icon>
