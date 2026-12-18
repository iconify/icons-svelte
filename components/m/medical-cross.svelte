<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h7e9cjbnc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h7e9cjbnc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:medical-cross" {...props}></Icon>
