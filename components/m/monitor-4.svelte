<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m8v5odbnp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m8v5odbnp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:monitor-4" {...props}></Icon>
