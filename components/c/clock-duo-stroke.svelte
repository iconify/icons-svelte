<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i2x13e2kj.css';
import '../../css/s/scoq7ce1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i2x13e2kj"/><path class="scoq7ce1v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:clock-duo-stroke" {...props}></Icon>
