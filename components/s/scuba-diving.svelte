<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s6p97c28b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s6p97c28b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:scuba-diving" {...props}></Icon>
