<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f3fbq-eyl.css';
import '../../css/o/osf1ekb9r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f3fbq-eyl"/><path class="osf1ekb9r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:dumbbell-duo-stroke" {...props}></Icon>
