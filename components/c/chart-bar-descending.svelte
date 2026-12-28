<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ic-ho0nff.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ic-ho0nff"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:chart-bar-descending" {...props}></Icon>
