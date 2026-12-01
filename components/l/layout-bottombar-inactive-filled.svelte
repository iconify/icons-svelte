<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z-qb7ab7k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z-qb7ab7k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:layout-bottombar-inactive-filled" {...props}></Icon>
