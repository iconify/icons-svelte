<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ezv117bbe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ezv117bbe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-compass" {...props}></Icon>
