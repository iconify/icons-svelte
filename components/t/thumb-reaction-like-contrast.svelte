<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/ofnyp3-_r.css';
import '../../css/i/ix-d_rbfj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ofnyp3-_r"/><path class="ix-d_rbfj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:thumb-reaction-like-contrast" {...props}></Icon>
