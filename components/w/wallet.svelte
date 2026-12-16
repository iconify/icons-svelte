<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/adx4dibci.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="adx4dibci"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:wallet" {...props}></Icon>
