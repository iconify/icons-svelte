<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b8b_qy-lb.css';
import '../../css/g/gnhodvpuw.css';
import '../../css/c/cv93njbqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="b8b_qy-lb"/><path class="gnhodvpuw"/><path class="cv93njbqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:itunes-light" {...props}></Icon>
