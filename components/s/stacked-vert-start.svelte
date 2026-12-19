<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/et6e2ebok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="et6e2ebok"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:stacked-vert-start" {...props}></Icon>
