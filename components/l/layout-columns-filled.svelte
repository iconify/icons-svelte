<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/imzpyzb8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="imzpyzb8i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:layout-columns-filled" {...props}></Icon>
