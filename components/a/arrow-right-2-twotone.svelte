<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pz9u3cboa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pz9u3cboa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-right-2-twotone" {...props}></Icon>
