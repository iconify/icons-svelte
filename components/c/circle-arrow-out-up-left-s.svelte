<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z91knl7um.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z91knl7um"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-out-up-left-s" {...props}></Icon>
