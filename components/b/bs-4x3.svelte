<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hivyiobii.css';
import '../../css/b/bk0ffll6i.css';
import '../../css/k/k1el0dv6q.css';
import '../../css/t/tlcwxh30o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":640,"height":480};
const content = `<path class="hivyiobii"/><path class="bk0ffll6i"/><path class="k1el0dv6q"/><path class="tlcwxh30o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="flag:bs-4x3" {...props}></Icon>
