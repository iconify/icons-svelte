<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q_6lz1b8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q_6lz1b8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:phone-off" {...props}></Icon>
