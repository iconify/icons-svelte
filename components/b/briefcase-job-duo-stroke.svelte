<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o6prybxow.css';
import '../../css/v/v9ild9b6h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o6prybxow"/><path class="v9ild9b6h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:briefcase-job-duo-stroke" {...props}></Icon>
