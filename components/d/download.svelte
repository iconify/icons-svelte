<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/exlml80my.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="exlml80my"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:download" {...props}></Icon>
