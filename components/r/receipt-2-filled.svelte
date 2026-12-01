<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s1zy869kd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s1zy869kd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:receipt-2-filled" {...props}></Icon>
