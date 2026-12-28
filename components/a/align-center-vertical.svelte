<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/snt3zobpe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="snt3zobpe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:align-center-vertical" {...props}></Icon>
