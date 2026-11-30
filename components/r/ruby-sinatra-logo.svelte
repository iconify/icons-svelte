<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cyyhjkuyd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cyyhjkuyd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ruby-sinatra-logo" {...props}></Icon>
