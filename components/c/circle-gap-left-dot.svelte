<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/obov7lbbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="obov7lbbi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-gap-left-dot" {...props}></Icon>
