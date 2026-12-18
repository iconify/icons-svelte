<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hf33-dbat.css';
import '../../css/b/b7bvyhbnh.css';
import '../../css/b/bpkqkccnr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hf33-dbat"/><path class="b7bvyhbnh"/><path class="bpkqkccnr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:linkedin-duo-solid" {...props}></Icon>
