<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/do_shrbyn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="do_shrbyn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:chevrons-up-down" {...props}></Icon>
