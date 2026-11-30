<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cl3m5ab7v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cl3m5ab7v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ory-logo" {...props}></Icon>
