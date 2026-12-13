<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f40im9bvp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f40im9bvp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:log-in" {...props}></Icon>
