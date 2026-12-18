<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nq1jp1b9g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nq1jp1b9g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:heart" {...props}></Icon>
