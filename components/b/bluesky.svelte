<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hhq1gibhs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hhq1gibhs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:bluesky" {...props}></Icon>
