<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx6pz-ejl.css';
import '../../css/s/sr19grb9y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jx6pz-ejl"/><path class="sr19grb9y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-dislike-contrast" {...props}></Icon>
