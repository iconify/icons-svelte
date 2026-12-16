<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h51uxgb3z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h51uxgb3z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:bars-sort" {...props}></Icon>
