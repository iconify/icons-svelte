<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w998gqblj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w998gqblj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:sterling" {...props}></Icon>
