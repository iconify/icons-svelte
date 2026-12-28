<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kd6cc9ejs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kd6cc9ejs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:golf-ball" {...props}></Icon>
