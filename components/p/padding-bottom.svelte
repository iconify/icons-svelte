<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sx8utwkan.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sx8utwkan"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:padding-bottom" {...props}></Icon>
