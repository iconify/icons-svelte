<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b1qfuotbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b1qfuotbd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:lightbulb-off" {...props}></Icon>
