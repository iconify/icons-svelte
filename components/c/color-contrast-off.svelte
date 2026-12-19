<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b2qj4ceeu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="b2qj4ceeu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:color-contrast-off" {...props}></Icon>
