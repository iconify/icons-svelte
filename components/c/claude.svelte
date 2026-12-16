<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/co8b9hbob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="co8b9hbob"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:claude" {...props}></Icon>
