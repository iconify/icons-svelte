<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/abwa4u3ye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="abwa4u3ye"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-align-vert-br" {...props}></Icon>
