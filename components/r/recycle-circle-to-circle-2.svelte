<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ymn8adchv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ymn8adchv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:recycle-circle-to-circle-2" {...props}></Icon>
