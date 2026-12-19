<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g62lm5dov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g62lm5dov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:shape-circle" {...props}></Icon>
