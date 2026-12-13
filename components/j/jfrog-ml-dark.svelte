<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pw7ntks7y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="pw7ntks7y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:jfrog-ml-dark" {...props}></Icon>
