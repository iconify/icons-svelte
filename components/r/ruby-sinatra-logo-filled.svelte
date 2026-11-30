<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s_r9ib8eu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s_r9ib8eu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ruby-sinatra-logo-filled" {...props}></Icon>
