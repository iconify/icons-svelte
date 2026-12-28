<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y7jh4nblp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y7jh4nblp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:chart-bar-y-axis" {...props}></Icon>
