<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kwk4n82cf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kwk4n82cf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:carrot" {...props}></Icon>
