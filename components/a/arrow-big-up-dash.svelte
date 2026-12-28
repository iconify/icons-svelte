<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gnhh723ih.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gnhh723ih"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:arrow-big-up-dash" {...props}></Icon>
