<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/opgr9y3rd.css';
import '../../css/o/o7kgjzu4r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="opgr9y3rd"/><path class="o7kgjzu4r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-off-filled" {...props}></Icon>
