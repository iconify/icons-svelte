<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h1178bbjl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h1178bbjl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-one" {...props}></Icon>
