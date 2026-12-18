<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jwirw48nw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="jwirw48nw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:kloudkit-testshed-light" {...props}></Icon>
