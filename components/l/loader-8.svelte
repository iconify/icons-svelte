<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fm8iepbll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fm8iepbll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:loader-8" {...props}></Icon>
