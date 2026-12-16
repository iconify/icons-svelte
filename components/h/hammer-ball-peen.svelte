<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sp3gydb-r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sp3gydb-r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide:hammer-ball-peen" {...props}></Icon>
