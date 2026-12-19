<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jql7x0czr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jql7x0czr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:align-content-flex-start" {...props}></Icon>
